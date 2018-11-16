# Task implementation using Trailblazer stack

Task link: https://prodigycommerce.atlassian.net/browse/PROD-1223

Mockups:
https://projects.invisionapp.com/d/main#/console/12751995/309080810/preview
https://projects.invisionapp.com/d/main#/console/12751995/306392389/preview
https://projects.invisionapp.com/d/main#/console/12751995/306394167/preview
https://projects.invisionapp.com/d/main#/console/12751995/276849926/preview

We need to implement endpoint for order refund line items recalculation. Endpoint should receive request with array of hashes with line_item ids and qty. Then we should response with new amounts for specified line items.

First we need to implement route:

## Route

This feature implies user to be any logged in merchant/developer. So our route should be under `account` namespace.
Order return related to store so next we need to find `resouces :store` under `account` namespace.
Then we need to find `returns` with `shallow: true` to make our url more compact and simple. Here we're gonna need `:return_id`.

We don't have `replacement` resources in database but we still operate with custom resources in a REST way. Use only conventional rails actions (create, show, index, update, destroy)

`config/routes.rb`

```
namespace :api do
  namespace :v1 do
    namespace: account do
      resources :stores do
        resources :returns do
          scope module: :returns do
            namespace :calculation do
              resource :replacement, only: :show
            end
          end
        end
      end
    end
  end
end
```

So our endpoint will look like this `/api/v1/account/returns/:return_id/calculation/replacement`

Let's create controller spec first.

In a controller specs we need to check `unauthenticated`, `unauthorized`, `fail` (wrong params) and `success` cases using dry-validation schemas (located in `spec/support/schemas`)
Also we need to add 1 common spec to check if apipie doc was included

`spec/controllers/api/v1/account/stores/returns/calculation/replacements_controller_spec.rb`

```
require 'support/schemas/errors'

RSpec.describe Api::V1::Account::Stores::Returns::Calculation::ReplacementsController, :show_in_doc, type: :controller do
end
```

if we run `rspec ./spec/controllers/api/v1/account/stores/returns/calculation/replacements_controller_spec.rb` we will have:

`uninitialized constant Api::V1::Account::Stores::Returns::Calculation`

Create controller:

`app/controllers/api/v1/account/stores/returns/calculation/replacements_controller.rb`

```
module Api
  module V1
    module Account
      module Stores
        module Returns
          module Calculation
            class ReplacementsController < ::Api::V1::UserAuthenticationController
              def show
              end
            end
          end
        end
      end
    end
  end
end
```

Now we will can successfully run our spec with this result:

```
0 examples, 0 failures
```

Let's add spec that checks that apipie doc file is included in a controller:

`spec/controllers/api/v1/account/stores/returns/receive/replace_calculations_spec.rb`

```
specify { expect(described_class).to be < ::Api::V1::Account::Stores::Returns::Calculation::ReplacementsDoc }
```

Now we will have this error:

```
Failures:

  1) Api::V1::Account::Stores::Returns::Calculation::ReplacementsController
     Failure/Error: specify { expect(described_class).to be < ::Api::V1::Account::Stores::Returns::Calculation::ReplacementsDoc }

     NameError:
       uninitialized constant Api::V1::Account::Stores::Returns::Calculation::ReplacementsDoc
```

According to our mockup image we can edit array of line item quantities. So basically we need to receive line item ids and their quantities.

Let's create doc file and use `filter` root parameter.

`app/docs/api/v1/account/stores/returns/calculation/replacements_doc.rb`

```
module Api
  module V1
    module Account
      module Stores
        module Returns
          module Calculation
            module ReplacementsDoc
              extend Apipie::DSL::Concern

              api :GET, '/v1/account/returns/:return_id/calculation/replacement', 'Return recalculated line items amount'

              param :filter, Array, required: false, desc: 'Filter line items for recalculation' do
                param :id, Integer, required: true,
                                    desc: 'Should be included in order return line-item list'
                param :quantity, Integer, required: true,
                                          desc: 'Should be lower than ordered quantity and not lower than 0'
              end

              def show; end
            end
          end
        end
      end
    end
  end
end
```

Let's include this apipie doc to our controller

```
module Api
  module V1
    module Account
      module Stores
        module Returns
          module Calculation
            class ReplacementsController < ::Api::V1::UserAuthenticationController
              include ::Api::V1::Account::Stores::Returns::Calculation::ReplacementsDoc
            end
          end
        end
      end
    end
  end
end
```

rspec

`1 example, 0 failures`

First successful test.

Add authentication spec:

```
require 'support/schemas/errors'

RSpec.describe Api::V1::Account::Stores::Returns::Calculation::ReplacementsController, :show_in_doc, type: :controller do
  specify { expect(described_class).to be < ::Api::V1::Account::Stores::Returns::Calculation::ReplacementsDoc }

  describe 'GET #show' do
    let(:order) { create(:order) }
    let(:order_return) { create(:order_return, order: order) }

    context 'unauthenticated' do
      before { get :show, params: { return_id: order_return.id } }

      it { is_expected.to respond_with :unauthorized }
    end
  end
end
```

Now we should have this output after running `rspec spec/controllers/api/v1/account/stores/returns/calculation/replacements_controller_spec.rb`

```
Api::V1::Account::Stores::Returns::Calculation::ReplacementsController
  should be < Api::V1::Account::Stores::Returns::Calculation::ReplacementsDoc
  GET #show
    unauthenticated
      should respond with 401

Top 2 slowest examples (0.10938 seconds, 95.8% of total time):
  Api::V1::Account::Stores::Returns::Calculation::ReplacementsController GET #show unauthenticated should respond with 401
    0.10271 seconds ./spec/controllers/api/v1/account/stores/returns/calculation/replacements_controller_spec.rb:14
  Api::V1::Account::Stores::Returns::Calculation::ReplacementsController should be < Api::V1::Account::Stores::Returns::Calculation::ReplacementsDoc
    0.00667 seconds ./spec/controllers/api/v1/account/stores/returns/calculation/replacements_controller_spec.rb:5

Finished in 0.11419 seconds (files took 8.45 seconds to load)
2 examples, 0 failures
```

2 successfull specs

Time to implement fail spec:

```
require 'support/schemas/errors'

RSpec.describe Api::V1::Account::Stores::Returns::Calculation::ReplacementsController, :show_in_doc, type: :controller do
  specify { expect(described_class).to be < ::Api::V1::Account::Stores::Returns::Calculation::ReplacementsDoc }

  describe 'GET #show' do
    let(:store) { create(:store) }
    let(:merchant_owner) { create(:user, :with_attached_store, store: store) }
    let(:order) { create(:order, store: store) }
    let(:order_return) { create(:order_return, order: order) }

    context 'unauthenticated' do
      before { get :show, params: { return_id: order_return.id } }

      it { is_expected.to respond_with :unauthorized }
    end

    context 'authenticated' do
      before { sign_in merchant_owner }

      context 'fail' do
        context 'wrong params' do
          before { get :show, params: { return_id: order_return.id, filter: {} } }

          it 'matches error schema' do
            expect(response).to be_unprocessable
            expect(response).to match_schema(SharedErrorSchema)
          end
        end
      end
    end
  end
end
```

```
Failures:

  1) Api::V1::Account::Stores::Returns::Calculation::ReplacementsController GET #show authenticated fail wrong params matches error schema
     Failure/Error: expect(response).to be_unprocessable
       expected `#<ActionDispatch::TestResponse:0x0000562af0619510 @mon_owner=nil, @mon_count=0, @mon_mutex=#<Thread::...ch::Http::Headers:0x0000562af0622520 @req=#<ActionController::TestRequest:0x0000562af0619678 ...>>>>.unprocessable?` to return true, got false
```

Now time to add some business logic

```
module Api
  module V1
    module Account
      module Stores
        module Returns
          module Calculation
            class ReplacementsController < ::Api::V1::UserAuthenticationController
              include ::Api::V1::Account::Stores::Returns::Calculation::ReplacementsDoc

              def show
                result = run ::Account::Order::Relation::OrderReturn::Replacement::Calculate

                if result.success?
                  render json: result['representer.render.class'].new.render(@model, result['renderer_options']).to_json
                else
                  render_json_api_errors(result, status: :unprocessable_entity)
                end
              end
            end
          end
        end
      end
    end
  end
end
```

We now have failed test with this error:

`Unable to autoload constant Account::Order::Relation::OrderReturn::Replacement::Calculate`

We need to switch to tests for our new operation

Create `spec/concepts/account/order/relation/order_return/replacement/calculate_spec.rb`

Here we need to test our business logic using integration-like tests. Because we need to check that integrated contracts works as expected.

Basic operation test scaffold will look like this:

```
RSpec.describe Account::Order::Relation::OrderReturn::Replacement::Calculate do
  let(:contract_errors) { subject['contract.default'].errors.messages }
  let(:store) { create(:store) }
  let(:merchant_owner) { create :user, :with_attached_store, store: store }

  subject { described_class.call(params, 'current_user' => merchant_owner) }

  describe 'Fail' do
  end

  describe 'Success' do
  end
end
```

`rspec ./spec/concepts/account/order/relation/order_return/replacement/calculate_spec.rb`

```
LoadError:
  Unable to autoload constant Account::Order::Relation::OrderReturn::Replacement::Calculate
```

Next, create operation:

`app/concepts/account/order/relation/order_return/replacement/calculate.rb`

```
class ::Account::Order::Relation::OrderReturn::Replacement::Calculate < Trailblazer::Operation
end
```

`rspec ./spec/concepts/account/order/relation/order_return/replacement/calculate_spec.rb`

`0 examples, 0 failures`

Add first test to check if order refund was not found:

```
RSpec.describe Account::Order::Relation::OrderReturn::Replacement::Calculate do
  let(:contract_errors) { subject['contract.default'].errors.messages }
  let(:store) { create(:store) }
  let(:order) { create(:order, store: store) }
  let(:order_return) { create(:order, order: order) }
  let(:current_user) { create :user, :with_attached_store, store: store }
  let(:params) { {} }

  subject { described_class.call(params, 'current_user' => current_user) }

  describe 'Fail' do
    context 'order return is not found' do
      specify { expect { subject }.to raise_error(ActiveRecord::RecordNotFound, /Couldn't find OrderReturn/) }
    end
  end

  describe 'Success' do
  end
end
```

And now cover failed scenario:

```
class ::Account::Order::Relation::OrderReturn::Replacement::Calculate < Trailblazer::Operation
  step :model!

  def model!(options, params:, **)
    options['model'] = OrderReturn.find(params[:return_id])
  end
end
```

Now write test for not authorized users

```
...
context 'user is not authorized' do
  let(:another_store) { create(:store) }
  let(:order) { create(:order, store: another_store) }
  let(:order_return_from_different_store) { create(:order_return, order: order) }
  let(:params) { { return_id: order_return_from_different_store.id } }

  specify { expect { subject }.to raise_error(Pundit::NotAuthorizedError) }
end
...
```

Cover this failed scenario:

```
class ::Account::Order::Relation::OrderReturn::Replacement::Calculate < Trailblazer::Operation
  step :model!
  step Policy::Pundit(OrderReturnPolicy, :calculate_replacement?)
  failure Nested(Lib::Step::NotAuthorized)

  def model!(options, params:, **)
    options['model'] = OrderReturn.find(params[:return_id])
  end
end
```

We will now have failed spec because we didn't implement `calculate_replacement?` method for `order_return_policy.rb`

`app/policies/order_return_policy.rb`

```
class OrderReturnPolicy
  include OrderManagement

  def initialize(user, order_return)
    @user = user
    @order_return = order_return
    @order = order_return.order
    @store = @order.store
    @member = Member.new(user)
  end

  def create?
    able_to_manage_order?
  end

  def update?
    able_to_manage_order?
  end

  def calculate_replacement?
    able_to_manage_order?
  end

  private

  attr_reader :user, :member, :order_return, :order, :store
end
```

And cover this policy with separate unit test (using pundit matchers)

`spec/policies/order_return_policy_spec.rb`

```
RSpec.describe OrderReturnPolicy do
  let(:subject) { described_class }

  let(:store) { create(:store) }
  let(:live_order) { create(:order, store: store) }
  let(:test_order) { create(:order, store: store, test: true) }
  let(:live_order_return) { build(:order_return, order: live_order) }
  let(:test_order_return) { build(:order_return, order: test_order) }
  let(:owner) { create(:user, :with_attached_store, role: :merchant_owner, store: store) }
  let(:developer) { create(:user, :with_attached_store, role: :developer_owner, store: store) }
  let(:admin) { create(:user, :with_attached_store, role: :merchant_admin, store: store) }
  let(:staff) { create(:user, :with_attached_store, role: :merchant_staff, store: store) }
  let(:manager) { create(:user, :with_attached_store, role: :merchant_manager, store: store) }

  shared_examples :able_to_manage do
    it 'denies access for guests' do
      expect(subject).not_to permit(nil, live_order_return)
    end

    it 'denies access for staff and lower' do
      expect(subject).not_to permit(staff, live_order_return)
    end

    it 'grants access for manager and higher' do
      expect(subject).to permit(manager, live_order_return)
    end

    it 'grants access for merchant manager and higher to create order cancellation' do
      expect(subject).to permit(owner, test_order_return)
      expect(subject).to permit(owner, live_order_return)
      expect(subject).to permit(admin, test_order_return)
      expect(subject).to permit(admin, live_order_return)
      expect(subject).to permit(manager, test_order_return)
      expect(subject).to permit(manager, live_order_return)
    end

    it 'grants access for developer to create test order cancellation' do
      expect(subject).to permit(developer, test_order_return)
    end

    it 'denies access for developer to create live order cancellation' do
      expect(subject).not_to permit(developer, live_order_return)
    end
  end

  permissions :create? do
    it_behaves_like :able_to_manage
  end

  permissions :update? do
    it_behaves_like :able_to_manage
  end

  permissions :calculate_replacement? do
    it_behaves_like :able_to_manage
  end
end
```

Now we have 2 passed tests for calculate operation

Let's add more context:

```
context 'empty params' do
end

context 'incorrect quantity' do
end

context 'line item is not available' do
end
```

Write spec for empty params context:

```
context 'empty params' do
  let(:params) { { return_id: order_return.id } }
  let(:errors) { { filter: ['must be filled'] } }

  it 'has correct errors' do
    expect(subject).to be_failure
    expect(contract_errors).to match errors
  end
end
```

To fix this spec we need to add contract layer for our operation

```
class ::Account::Order::Relation::OrderReturn::Replacement::Calculate < Trailblazer::Operation
  step :model!
  step Policy::Pundit(OrderReturnPolicy, :calculate_replacement?)
  failure Nested(Lib::Step::NotAuthorized)

  step Contract::Build(constant: Account::Order::Relation::OrderReturn::Replacement::Contract::Calculate)
  step Contract::Validate(), fail_fast: true

  def model!(options, params:, **)
    options['model'] = OrderReturn.find(params[:return_id])
  end
end
```

`app/concepts/account/order/relation/order_return/replacement/contract/calculate.rb`


Let's add simple validation first

```
module Account::Order::Relation::OrderReturn::Replacement::Contract
  class Calculate < Reform::Form
    include Dry
    feature Coercion

    collection :filter, populate_if_empty: OpenStruct, virtual: true, default: [] do
      property :id, type: Types::Form::Int
      property :quantity, type: Types::Form::Int
    end

    validation :default do
      required(:filter).filled(:array?)
    end
  end
end

```

Explanation of some options:

`collection` - means that we waiting array under `filter` param
`virtual` - specifies that given attribute does not exist in model thus can not be mapped on a model automagically (using Persist macro).
`populate_if_empty` - works as a form wrapper for nested data. In our case we populate filter as `OpenStruct` because it is a virtual attribute. Normally we would use related model classes.
`default: []` - sets empty array for filter parameter if client provides { filter: nil } params

Now we have 3 passed tests.

Calculated line items should be present in order refund:

```
context 'line item is not available' do
  let(:unavailable_line_item) { create(:line_item, order: order, quantity: 2) }
  let(:params) { { return_id: order_return.id, filter: [id: line_item.id, quantity: 1] } }
  let(:erors) do
    {
      filter: [
        [
          0,
          {
            id: ['this line item can not be replaced']
          }
        ]
      ]
    }
  end

  it 'has correct errors' do
    expect(subject).to be_failure
    expect(contract_errors).to match errors
  end
end
```

Now, add custom validation block to check if line item is included in order_refund relation through refunded_line_items


`contract`

```
validation :valid_line_item_id, if: :default, with: { form: true } do
  configure do
    config.messages = :i18n
    config.namespace = :order_return_replacement

    option :form
  end

  required(:filter).each do
    schema do
      required(:id).filled(:int?)

      validate(valid_line_item_id?: %i[id]) do |id|
        form.model.line_items.ids.include?(id)
      end
    end
  end
end
```

With `if: :default` we are checking that previous validation (with `:default` symbol) successfully passed. And only after that our `:valid_line_item_id` block will be called.

With `configure` block we change i18n namespace for our custom validation. Now we need to create `order_return_replacement` key in custom_error_messages.yml file.


`config/locales/custom_error_messages.yml`

en:
  errors:
    ...
    rules:
      ...
      order_return_replacement:
        valid_line_item_id?: this line item can not be replaced


`option :form` allows us to use form object insisde validation blocks

Then we manually describe our custom validation block using common ruby methods.

`form.model` - this is our `order_return` resource that was found in operation.

4 specs passed

What if client sends us incorrect quantity. We don't want to trigger calculation service for it. Let's add more validations.

`spec`

```
context 'incorrect quantity' do
  let(:valid_line_item) { create(:line_item, order: order, quantity: 3) }
  let(:params) { { return_id: order_return.id, filter: [id: valid_line_item.id, quantity: 4] } }
  let(:errors) do
    {
      filter: [
        [
          0,
          {
            quantity: ['quantity should not be greater than returned line item quantity']
          }
        ]
      ]
    }
  end

  before { create(:returned_line_item, quantity: 2, line_item: valid_line_item, order_return: order_return) }

  it 'has correct errors' do
    expect(subject).to be_failure
    expect(contract_errors).to match errors
  end
end
```

Now new contract validation implementation

```
validation :valid_item_quantity, if: :valid_line_item_id, with: { form: true } do
  configure do
    config.messages = :i18n
    config.namespace = :order_return_replacement

    option :form
  end

  required(:filter).each do
    schema do
      required(:id).filled(:int?)
      required(:quantity).filled(:int?, gteq?: 0)

      validate(valid_quantity?: %i[id quantity]) do |id, quantity|
        returned_line_item = form.model.returned_line_items.find_by(line_item_id: id)
        quantity <= returned_line_item.quantity
      end
    end
  end
end
```

This validate block will find needed returned_line_item relation and check that requested amount is not bigger than recorded.

Also we have `gteq?: 0` check. This is one of default dry-validation predicates http://dry-rb.org/gems/dry-validation/basics/built-in-predicates/. It checks that value is greater or equal to 0. Custom validate block will trigger only after that predicate validation will be passed.

Add message:

```
order_return_replacement:
  valid_line_item_id?: this line item can not be replaced
  valid_quantity?: quantity should not be greater than returned line item quantity
```

Now we should have 5 success specs.

Implement first success test scenario

We need to write complex test that will assert all recalculated values following business logic:

Prepare environment and expectations:

`spec`

```
context 'when requested all available line items' do
  let(:order) { create(:order, store: store, tax_amount: 10.0) }

  let(:first_line_item) { create(:line_item, order: order, quantity: 2, tax_amount: 10) }
  let(:second_line_item) { create(:line_item, order: order, quantity: 3, tax_amount: 5) }
  let(:params) { { return_id: order_return.id, filter: [{ id: first_line_item.id, quantity: 2 }, { id: second_line_item.id, quantity: 3 }] } }

  let(:expected_return_subtotal_amount) do
    first_line_item.unit_price * first_line_item.quantity + second_line_item.unit_price * second_line_item.quantity
  end

  let(:expected_return_tax_amount) do
    (first_line_item.tax_amount * first_line_item.quantity) / first_line_item.quantity +
      (second_line_item.tax_amount * second_line_item.quantity) / second_line_item.quantity
  end

  let(:expected_total) do
    expected_return_subtotal_amount + expected_return_tax_amount
  end

  before do
    create(:return_authorization_setting, store: store)
    create(:returned_line_item, quantity: 2, line_item: first_line_item, order_return: order_return)
    create(:returned_line_item, quantity: 3, line_item: second_line_item, order_return: order_return)
  end

  it 'recalculates properly' do
    expect(subject).to be_success

    model = subject['model']

    expect(model.return_subtotal).to eq expected_return_subtotal_amount
    expect(model.return_tax_amount).to eq expected_return_tax_amount
    expect(model.return_total).to eq expected_total
    expect(model.calculated_return_line_items).to match_array([first_line_item, second_line_item])
    expect(model.calculated_return_line_items.pluck(:quantity)).to match_array([first_line_item.quantity, second_line_item.quantity])
  end
end
```

We will need to decorate our model.

We have specific decorator for calculations with virtual attr_accessors where we will add our custom attributes for representation layer so first of all we decorate our model with OrderReturnDecorator

Let's add new step for this

```
success :decorate_model!

def decorate_model!(options, model:, **)
  options['model'] = Orders::Calculation::ReturnDecorator.new(model)
end
```

We already have calculator services (callable classes). So they can be used in our operation for all recalculation logic. Feel free to use this approach and add your own reusable services or steps with callable classes.

```
success :available_line_items!
success :recalculate_subtotal!
success :recalculate_tax!
success :recalculate_total!

success :calculated_return_line_items!

def available_line_items!(options, model:, **)
  contract = options['contract.default']
  options['filter'] = contract.to_nested_hash[:filter]
  options['line_items_for_calculation'] = model.line_items.where(id: contract.filter.map(&:id))
end

def recalculate_subtotal!(line_items_for_calculation:, filter:, model:, **)
  args = [line_items_for_calculation, filter: filter]
  model.return_subtotal = Account::Order::Relation::Refund::Lib::Helper::SubtotalCalculator.new(*args).call
end

def recalculate_tax!(line_items_for_calculation:, model:, filter:, **)
  args = [line_items_for_calculation, filter: filter]
  model.return_tax_amount = Account::Order::Relation::Refund::Lib::Helper::TaxCalculator.new(*args).call
end

def recalculate_total!(model:, **)
  model.return_total = (model.return_subtotal + model.return_tax_amount).floor(2)
end

def calculated_return_line_items!(model:, line_items_for_calculation:, filter:, **)
  model.calculated_return_line_items = line_items_for_calculation.map do |line_item|
    line_item.quantity = filter.detect { |filtered_line_item| line_item.id == filtered_line_item[:id] }[:quantity]
    line_item
  end
end
```

Now our model has all needed information with recalculated amounts.

It's time to go back to our controller specs.

Add authorization spec:

```
context 'unauthorized' do
  let(:order) { create(:order) }
  let(:forbidden_order_return) { create(:order_return, order: order) }

  before { get :show, params: { return_id: forbidden_order_return.id } }

  it { is_expected.to respond_with :forbidden }
end
```

It should pass at this moment.

All we need to add is success spec with schema matching.

Prepare environment and add expectations.

```
context 'success' do
  let(:first_line_item) { create(:line_item, order: order, quantity: 2, tax_amount: 10) }
  let(:second_line_item) { create(:line_item, order: order, quantity: 3, tax_amount: 5) }

  before do
    create(:return_authorization_setting, store: store)
    create(:returned_line_item, line_item: first_line_item, quantity: 2, order_return: order_return)
    create(:returned_line_item, line_item: second_line_item, quantity: 3, order_return: order_return)
  end

  context 'with all includes' do
    before do
      get :show, params: {
        return_id: order_return.id,
        filter: [{ id: first_line_item.id, quantity: 1 }, { id: second_line_item.id, quantity: 3 }],
        include: 'calculated-return-line-items.variant'
      }
    end

    it 'matches schema' do
      expect(response).to be_ok
      expect(response).to match_schema(ReplacementCalculationMaxSchema)
    end
  end

  context 'without includes' do
    before do
      get :show, params: {
        return_id: order_return.id,
        filter: [{ id: first_line_item.id, quantity: 1 }, { id: second_line_item.id, quantity: 3 }],
      }
    end

    it 'matches schema' do
      expect(response).to be_ok
      expect(response).to match_schema(ReplacementCalculationMinSchema)
    end
  end
end
```

We use 2 success scenario context. 1 for minimal data request (without includes) and 1 for max (with all available includes).

Test will fail because we didn't implement any representer.

Trailblazer operation DSL allows us to add representer information into our options (context).

```
extend Representer::DSL

representer :render, JSONAPI::Serializable::Renderer
```

Now we can access this representer class with `result['representer.render.class']` in our controller and use it to instantiate and call render with our `subject['model']`. Also we need to provide second argument to render method with options. We use `options['renderer_options']` parameter operations which is available in controller by `result['renderer_options']`. Read more about jsonapi-rb options http://jsonapi-rb.org/guides/serialization/rendering.html

Full example:

```
def show
  result = run ::Account::Order::Relation::OrderReturn::Replacement::Calculate

   result.success?
    render json: result['representer.render.class'].new.render(@model, result['renderer_options']).to_json
  else
    render_json_api_errors(result, status: :unprocessable_entity)
  end
end
```

Create main representer using jsonapi-rb base class

`app/concepts/account/order/relation/order_return/replacement/representer/calculate.rb`

```
module Account::Order::Relation::OrderReturn::Replacement::Representer
  class Calculate < ::Lib::Representer::JsonapiRb::BaseRepresenter
    type 'order-returns'

    attributes :status,
               :return_subtotal,
               :return_tax_amount,
               :return_total

    has_many :calculated_return_line_items
  end
end
```

Next we need to create representer for calculated_return_line_items.

`app/concepts/account/order/relation/order_return/replacement/representer/line_item.rb`

```
module Account::Order::Relation::OrderReturn::Replacement::Representer
  class LineItem < ::Lib::Representer::JsonapiRb::BaseRepresenter
    type 'calculated-return-line-items'

    attributes :quantity,
               :unit_price,
               :external_id,
               :name

    attribute :image_url do
      @object.variant.product.image
    end

    attribute :total do
      @object.quantity * @object.unit_price
    end

    has_one :variant
  end
end
```

Next - representer for variants

`app/concepts/account/order/relation/order_return/replacement/representer/variant.rb`

```
module Account::Order::Relation::OrderReturn::Replacement::Representer
  class Variant < ::Lib::Representer::JsonapiRb::BaseRepresenter
    type 'variants'

    attributes :sku,
               :price,
               :sale_price,
               :options,
               :external_id,
               :status
  end
end
```

Our representers are ready. And we need to define them in options

Add `renderer_options` using operation step:

`app/concepts/account/order/relation/order_return/replacement/operation/calculate.rb`

```
def prepare_renderer!(options, params:, **)
  options['renderer_options'] = {
    class: {
      'Orders::Calculation::ReturnDecorator': Account::Order::Relation::OrderReturn::Replacement::Representer::Calculate,
      LineItem: Account::Order::Relation::OrderReturn::Replacement::Representer::LineItem,
      Variant: Account::Order::Relation::OrderReturn::Replacement::Representer::Variant
    },
    include: Lib::Helper::IncludeParser.call(input: params[:include])
  }
end
```

This options will be 2nd argument for our renderer instance (in controller).

Now we need to define schemas

`spec/support/schemas/calculation/return_replacement.rb`

```
ReplacementCalculationMaxSchema = Dry::Validation.Schema(Strict) do
  input :hash?, :strict_keys?

  required(:data).schema do
    required(:id).filled(:str?)
    required(:type).filled(eql?: 'order-returns')
    required(:attributes).schema do
      required(:status).filled(:str?)
      required(:'return-total').filled(:str?)
      required(:'return-subtotal').filled(:str?)
      required(:'return-tax-amount').filled(:str?)
    end

    required(:relationships).schema do
      required(:'calculated-return-line-items').schema do
        required(:data).each do
          required(:type).filled(eql?: 'calculated-return-line-items')
          required(:id).filled(:str?)
        end
      end
    end
  end

  required(:included).each do
    required(:id).filled(:str?)
    required(:type).filled(:str?)
    required(:attributes).schema do
      # Line items
      optional(:quantity).filled(:int?)
      optional(:'unit-price').filled(:str?)
      optional(:total).filled(:str?)
      optional(:'external-id').filled(:str?)
      optional(:'image-url').filled(:str?)
      optional(:name).filled(:str?)
      optional(:total).filled(:str?)

      # Variant
      optional(:sku).filled(:str?)
      optional(:price).filled(:str?)
      optional(:'sale-price').filled(:str?)
      optional(:options).filled(:array?)
      optional(:'external-id').filled(:int?)
      optional(:status).filled(:str?)
    end

    optional(:relationships).schema do
      optional(:variant).schema do
        required(:data).schema do
          required(:type).filled(eql?: 'variants')
          required(:id).filled(:str?)
        end
      end
    end
  end
end

ReplacementCalculationMinSchema = Dry::Validation.Schema(Strict) do
  input :hash?, :strict_keys?

  required(:data).schema do
    required(:id).filled(:str?)
    required(:type).filled(eql?: 'order-returns')
    required(:attributes).schema do
      required(:status).filled(:str?)
      required(:'return-total').filled(:str?)
      required(:'return-subtotal').filled(:str?)
      required(:'return-tax-amount').filled(:str?)
    end

    required(:relationships).schema do
      required(:'calculated-return-line-items').schema do
        required(:meta).schema do
          required(:included).filled(eql?: false)
        end
      end
    end
  end
end
```

Now all controller tests should pass.

Regenerate apipie doc using `APIPIE_RECORD=examples rspec`.

Feature is done.